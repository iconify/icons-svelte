<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/skrtrwb5f.css';
import '../../css/x/xtr8dbbti.css';
import '../../css/c/c26q14boe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="skrtrwb5f"/><circle class="xtr8dbbti"/><path class="c26q14boe"/><line x1="11.5" x2="8.25" y1="15.5" y2="6.75"/><line x1="18" x2="14.5" y1="15.5" y2="6.75"/><line x1="7" x2="9.75" y1="6.75" y2="6.75"/><line x1="13" x2="15.75" y1="6.75" y2="6.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bicycle" {...props}></Icon>
