<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vyy1k5eyw.css';
import '../../css/q/q3vuh3bpq.css';
import '../../css/s/s9d8c4bsj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vyy1k5eyw"/><line x1="15" x2="9" y1="9" y2="15"/><circle class="q3vuh3bpq"/><path class="s9d8c4bsj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:discount-plus" {...props}></Icon>
