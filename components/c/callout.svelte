<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sfuyqj3rc.css';
import '../../css/f/fgjgyd9ou.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="sfuyqj3rc"/><line x1="7" x2="7" y1="9" y2="12.5"/><circle class="fgjgyd9ou"/><line x1="10.5" x2="17.5" y1="10" y2="10"/><line x1="10.5" x2="15" y1="14" y2="14"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:callout" {...props}></Icon>
