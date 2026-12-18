<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t387prbnt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t387prbnt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:speaker-on" {...props}></Icon>
