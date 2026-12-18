<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cobqbgd5u.css';
import '../../css/s/senfi6bto.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cobqbgd5u"/><path class="senfi6bto"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:vision-pro-contrast" {...props}></Icon>
