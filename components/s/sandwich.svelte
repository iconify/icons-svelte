<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/w/wq70ufbzl.css';
import '../../css/t/tntgf4b7a.css';
import '../../css/y/yuw49ubrd.css';
import '../../css/c/chd3xfbwg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="wq70ufbzl"/><path class="tntgf4b7a"/><path class="yuw49ubrd"/><path class="chd3xfbwg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:sandwich" {...props}></Icon>
