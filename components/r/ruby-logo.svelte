<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fbq3qabrm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fbq3qabrm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ruby-logo" {...props}></Icon>
