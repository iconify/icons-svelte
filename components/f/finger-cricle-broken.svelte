<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/z/zqwur5xla.css';
import '../../css/g/gwxz1lori.css';
import '../../css/h/hlmxu9biy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="zqwur5xla"/><path class="gwxz1lori"/><path class="hlmxu9biy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:finger-cricle-broken" {...props}></Icon>
