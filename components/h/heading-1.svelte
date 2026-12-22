<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/h/h9jkxz72a.css';
import '../../css/n/nz9opja6b.css';
import '../../css/v/v7_ijkbao.css';
import '../../css/h/h9lf3abrr.css';
import '../../css/p/pgmw1eegp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="h9jkxz72a"/><path class="nz9opja6b"/><path class="v7_ijkbao"/><path class="h9lf3abrr"/><path class="pgmw1eegp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:heading-1" {...props}></Icon>
