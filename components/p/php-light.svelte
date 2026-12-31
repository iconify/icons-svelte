<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fcw299b_v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="fcw299b_v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:php-light" {...props}></Icon>
