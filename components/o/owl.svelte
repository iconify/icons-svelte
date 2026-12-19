<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bqi6nnbzt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bqi6nnbzt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:owl" {...props}></Icon>
