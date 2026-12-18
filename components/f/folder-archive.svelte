<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wrfkiabvu.css';
import '../../css/q/qlkv_acjo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wrfkiabvu"/><line x1="12" x2="12" y1="7" y2="12.5"/><line x1="10.5" x2="12" y1="8.75" y2="8.75"/><line x1="12" x2="13.5" y1="11" y2="11"/><rect class="qlkv_acjo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:folder-archive" {...props}></Icon>
