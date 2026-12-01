<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ajwld_udn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ajwld_udn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:mouse-2-filled" {...props}></Icon>
