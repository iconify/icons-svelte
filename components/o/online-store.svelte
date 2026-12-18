<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gd3q278nl.css';
import '../../css/b/bgxizfn5e.css';
import '../../css/p/p2optgsat.css';
import '../../css/t/tt2mbzb8o.css';
import '../../css/q/qrw9lab2r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="gd3q278nl"/><line x1="3" x2="21" y1="9" y2="9"/><circle class="bgxizfn5e"/><circle class="p2optgsat"/><circle class="tt2mbzb8o"/><path class="qrw9lab2r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:online-store" {...props}></Icon>
