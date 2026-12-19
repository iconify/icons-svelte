<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/ng5lajzoi.css';
import '../../css/g/gkgdm6btz.css';
import '../../css/b/bmn2b7kxf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ng5lajzoi"/><path class="gkgdm6btz"/><path class="bmn2b7kxf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:next-broken" {...props}></Icon>
