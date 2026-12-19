<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/y_k7e1q6i.css';
import '../../css/i/idftbjrhn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="y_k7e1q6i"/><path class="idftbjrhn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:bag-plus" {...props}></Icon>
