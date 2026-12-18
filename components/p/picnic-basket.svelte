<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/n-tys2zyv.css';
import '../../css/n/n4botwy8v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="n-tys2zyv"/><line x1="3.9" x2="20.1" y1="14" y2="14"/><path class="n4botwy8v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:picnic-basket" {...props}></Icon>
