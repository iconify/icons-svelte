<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n2f3htb5x.css';
import '../../css/e/enp-co3rd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n2f3htb5x"/><path class="enp-co3rd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:discord-contrast" {...props}></Icon>
