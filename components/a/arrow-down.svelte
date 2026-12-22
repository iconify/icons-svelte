<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o3g7wckrk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o3g7wckrk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:arrow-down" {...props}></Icon>
