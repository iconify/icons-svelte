<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o4tg6r2ad.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/a40407g9k.css';
import '../../css/v/v54wj49kx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o4tg6r2ad secondary"/><g class="dt0cm9dhy primary"><path class="a40407g9k"/><path class="v54wj49kx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:filter-check-duo" {...props}></Icon>
