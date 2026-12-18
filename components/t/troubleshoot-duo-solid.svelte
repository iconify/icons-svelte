<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jnv5uwbcn.css';
import '../../css/d/dhlc37dfg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jnv5uwbcn"/><path class="dhlc37dfg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:troubleshoot-duo-solid" {...props}></Icon>
