<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/ui8qhkbqm.css';
import '../../css/a/a72a8xpfm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ui8qhkbqm"/><line x1="12" x2="12" y1="4.5" y2="2.75"/><path class="a72a8xpfm"/><line x1="7.5" x2="16.5" y1="17.5" y2="17.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pepper-mill" {...props}></Icon>
