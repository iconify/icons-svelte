<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/v/v9_1-udxi.css';
import '../../css/v/v96chjbzo.css';
import '../../css/j/jlso60a8m.css';
import '../../css/k/kkq3dhx5u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="v9_1-udxi"/><path class="v96chjbzo"/><path class="jlso60a8m"/><path class="kkq3dhx5u"/><path class="v9_1-udxi"/><path class="v96chjbzo"/><path class="jlso60a8m"/><path class="kkq3dhx5u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gamepad-directional-duotone" {...props}></Icon>
