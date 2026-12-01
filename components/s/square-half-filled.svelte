<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/svj928qnv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="svj928qnv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:square-half-filled" {...props}></Icon>
