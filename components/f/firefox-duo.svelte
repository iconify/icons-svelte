<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/je0zxrb-i.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/g9lc89qqm.css';
import '../../css/l/l9z65i5xm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="je0zxrb-i secondary"/><g class="dt0cm9dhy primary"><path class="g9lc89qqm"/><path class="l9z65i5xm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:firefox-duo" {...props}></Icon>
