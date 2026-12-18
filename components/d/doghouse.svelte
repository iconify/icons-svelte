<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/ubfrjfz-f.css';
import '../../css/y/yw0i5abcf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ubfrjfz-f"/><path class="yw0i5abcf"/><line x1="10" x2="14" y1="9.75" y2="9.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:doghouse" {...props}></Icon>
