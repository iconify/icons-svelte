<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mdd9rz7mo.css';
import '../../css/x/x6dci7t0n.css';
import '../../css/y/yvsf9nbdj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="mdd9rz7mo"/><path class="x6dci7t0n"/><path class="yvsf9nbdj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arm-sling" {...props}></Icon>
