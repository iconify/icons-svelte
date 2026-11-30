<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hvg4zpckf.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/k919_h8-x.css';
import '../../css/b/bqy2wmbhk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hvg4zpckf secondary"/><g class="dt0cm9dhy primary"><path class="k919_h8-x"/><path class="bqy2wmbhk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:gamepad-directional-duo" {...props}></Icon>
