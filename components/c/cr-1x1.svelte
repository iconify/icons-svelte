<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x2ob6bc_q.css';
import '../../css/p/puz9n3kgj.css';
import '../../css/c/cpfbo7rrl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="x2ob6bc_q"/><path class="puz9n3kgj"/><path class="cpfbo7rrl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:cr-1x1" {...props}></Icon>
