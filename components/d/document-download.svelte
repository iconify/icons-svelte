<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h1q120bim.css';
import '../../css/z/zoi56mtsx.css';
import '../../css/s/skm50jbxj.css';
import '../../css/c/ckmyi-b5d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h1q120bim"/><path class="zoi56mtsx"/><path class="skm50jbxj"/><path class="ckmyi-b5d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:document-download" {...props}></Icon>
