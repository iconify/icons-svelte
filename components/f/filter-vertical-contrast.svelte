<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zr9vd4-ii.css';
import '../../css/p/p89m5wbdp.css';
import '../../css/y/yg1zdibzt.css';
import '../../css/m/m-fx9dber.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="p89m5wbdp"/><path class="yg1zdibzt"/></g><path class="m-fx9dber"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:filter-vertical-contrast" {...props}></Icon>
