<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z7_52kb1r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z7_52kb1r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:copper-coin-3" {...props}></Icon>
