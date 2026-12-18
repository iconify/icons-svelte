<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bobzq2b4h.css';
import '../../css/p/phcxduv1v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bobzq2b4h"/><line x1="8" x2="16" y1="3.5" y2="3.5"/><path class="phcxduv1v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:test-pass" {...props}></Icon>
