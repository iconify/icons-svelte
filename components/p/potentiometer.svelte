<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/cwqw0vb7a.css';
import '../../css/a/a4l-2yvsl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cwqw0vb7a"/><line x1="3" x2="6" y1="16" y2="16"/><line x1="18" x2="21" y1="16" y2="16"/><path class="a4l-2yvsl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:potentiometer" {...props}></Icon>
