<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/yiykwnb5l.css';
import '../../css/l/lt-16jn4a.css';
import '../../css/m/m_on_qb2j.css';
import '../../css/r/r5r5gfb8d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yiykwnb5l"/><circle class="lt-16jn4a"/><circle class="m_on_qb2j"/><path class="r5r5gfb8d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:poison" {...props}></Icon>
