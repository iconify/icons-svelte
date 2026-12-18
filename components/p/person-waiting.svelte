<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c7q9cg9gy.css';
import '../../css/r/rflnz1scq.css';
import '../../css/p/ph0zs8b3y.css';
import '../../css/n/ngyannbnw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="c7q9cg9gy"/><path class="rflnz1scq"/><circle class="ph0zs8b3y"/><path class="ngyannbnw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:person-waiting" {...props}></Icon>
