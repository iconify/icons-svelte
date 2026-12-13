<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tjbfzi-bc.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nnqf65blg.css';
import '../../css/i/ijvubw0vs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary tjbfzi-bc"/><g class="dt0cm9dhy primary"><path class="nnqf65blg"/><path class="ijvubw0vs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:rust-duo" {...props}></Icon>
