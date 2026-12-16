<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/vsxcqxblr.css';
import '../../css/a/ae_rx-a4y.css';
import '../../css/n/nqo0csbfb.css';
import '../../css/j/j0b86emnt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="vsxcqxblr"/><path class="ae_rx-a4y"/><path class="nqo0csbfb"/><path class="j0b86emnt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:mail-user" {...props}></Icon>
