<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/loq915xua.css';
import '../../css/i/ishijgmaa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="loq915xua"/><path class="ishijgmaa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:building-apartment-two-contrast" {...props}></Icon>
