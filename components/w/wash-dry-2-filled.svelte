<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a-z-9l33o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a-z-9l33o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:wash-dry-2-filled" {...props}></Icon>
