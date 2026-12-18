<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/ssg8ofbfu.css';
import '../../css/r/rgd0vei8e.css';
import '../../css/l/ldn04ybda.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ssg8ofbfu"/><rect class="rgd0vei8e"/><path class="ldn04ybda"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:shape-tool" {...props}></Icon>
