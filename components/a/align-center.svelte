<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/k26e5j8dd.css';
import '../../css/q/q126d4brj.css';
import '../../css/q/q5nparb4o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="k26e5j8dd"/><path class="q126d4brj"/><path class="q5nparb4o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:align-center" {...props}></Icon>
