<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fa97wxb6q.css';
import '../../css/q/qai-bxbpy.css';
import '../../css/h/he-b50spf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fa97wxb6q"/><line x1="11" x2="13" y1="16.75" y2="16.75"/><circle class="qai-bxbpy"/><circle class="he-b50spf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:beard" {...props}></Icon>
