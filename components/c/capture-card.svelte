<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/yz_vz4boo.css';
import '../../css/o/oecch64td.css';
import '../../css/u/u640kac1e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="yz_vz4boo"/><path class="oecch64td"/><circle class="u640kac1e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:capture-card" {...props}></Icon>
