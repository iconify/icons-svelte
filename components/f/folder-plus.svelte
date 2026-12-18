<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wrfkiabvu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wrfkiabvu"/><line x1="12" x2="12" y1="11" y2="16"/><line x1="9.5" x2="14.5" y1="13.5" y2="13.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:folder-plus" {...props}></Icon>
