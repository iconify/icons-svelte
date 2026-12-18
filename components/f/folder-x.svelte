<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wrfkiabvu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wrfkiabvu"/><line x1="10" x2="14" y1="11.5" y2="15.5"/><line x1="14" x2="10" y1="11.5" y2="15.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:folder-x" {...props}></Icon>
