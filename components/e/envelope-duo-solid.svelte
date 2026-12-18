<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c5qoc23bg.css';
import '../../css/n/n_yckwbel.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c5qoc23bg"/><path class="n_yckwbel"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:envelope-duo-solid" {...props}></Icon>
