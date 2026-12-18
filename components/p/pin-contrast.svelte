<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q5ebqzbin.css';
import '../../css/a/azbmbwb1y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q5ebqzbin"/><path class="azbmbwb1y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:pin-contrast" {...props}></Icon>
