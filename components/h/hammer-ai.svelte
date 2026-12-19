<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iz_o_7pmd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iz_o_7pmd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hammer-ai" {...props}></Icon>
