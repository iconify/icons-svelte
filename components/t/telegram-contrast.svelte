<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q90agxhii.css';
import '../../css/k/kdl7etbug.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q90agxhii"/><path class="kdl7etbug"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:telegram-contrast" {...props}></Icon>
