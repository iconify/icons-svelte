<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qszk9bb1b.css';
import '../../css/w/w4e-7nruw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qszk9bb1b"/><path class="w4e-7nruw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:apple-logo-duo-stroke" {...props}></Icon>
