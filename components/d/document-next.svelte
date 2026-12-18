<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dsb_gebly.css';
import '../../css/s/skm50jbxj.css';
import '../../css/c/ckmyi-b5d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dsb_gebly"/><path class="skm50jbxj"/><path class="ckmyi-b5d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:document-next" {...props}></Icon>
