<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kotufo0io.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kotufo0io"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:tv" {...props}></Icon>
