<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/ty87qbcab.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ty87qbcab"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:turn-right-up" {...props}></Icon>
