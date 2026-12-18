<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/ugrehebes.css';
import '../../css/g/g2mwnfb5d.css';
import '../../css/a/abo7geoua.css';
import '../../css/v/vgd79abqp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ugrehebes"/><path class="g2mwnfb5d"/><path class="abo7geoua"/><path class="vgd79abqp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:balloon" {...props}></Icon>
