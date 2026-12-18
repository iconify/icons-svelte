<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hcef16ban.css';
import '../../css/v/vnkw86bka.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hcef16ban"/><path class="vnkw86bka"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:keyboard-wireless-contrast" {...props}></Icon>
