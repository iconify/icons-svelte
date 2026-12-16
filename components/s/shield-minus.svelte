<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tj6gtmsnc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tj6gtmsnc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:shield-minus" {...props}></Icon>
