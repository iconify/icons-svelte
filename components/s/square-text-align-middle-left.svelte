<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/siv9uspcb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="siv9uspcb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:square-text-align-middle-left" {...props}></Icon>
