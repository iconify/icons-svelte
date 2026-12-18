<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sa58qnbfx.css';
import '../../css/m/mlb_91b8q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sa58qnbfx"/><path class="mlb_91b8q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:android-contrast" {...props}></Icon>
