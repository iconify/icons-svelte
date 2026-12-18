<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/cv4lcxlzo.css';
import '../../css/u/uu5t1bcui.css';
import '../../css/h/hyig7huip.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cv4lcxlzo"/><path class="uu5t1bcui"/><circle class="hyig7huip"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pelican" {...props}></Icon>
