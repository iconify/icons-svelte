<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b1v953rtd.css';
import '../../css/g/gfht_jljd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="b1v953rtd"/><path class="gfht_jljd"/><line x1="3" x2="21" y1="21" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:person-falling" {...props}></Icon>
