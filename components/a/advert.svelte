<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dvosb9bga.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dvosb9bga"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:advert" {...props}></Icon>
