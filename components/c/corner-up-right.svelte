<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gmv06yb2h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gmv06yb2h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:corner-up-right" {...props}></Icon>
