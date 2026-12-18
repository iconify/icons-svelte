<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h37a1rb9y.css';
import '../../css/t/t-j1p1b-e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="h37a1rb9y"/><rect class="t-j1p1b-e"/><line x1="3" x2="11" y1="15.5" y2="15.5"/><line x1="3" x2="8" y1="19" y2="19"/><line x1="13" x2="21" y1="15.5" y2="15.5"/><line x1="13" x2="18" y1="19" y2="19"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:storyboard" {...props}></Icon>
