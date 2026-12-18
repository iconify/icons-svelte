<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fqh981f4q.css';
import '../../css/t/tgfkqabac.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fqh981f4q"/><line x1="4.5" x2="10.5" y1="15" y2="15"/><line x1="15" x2="15" y1="5.5" y2="19.5"/><circle class="tgfkqabac"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:title-case" {...props}></Icon>
