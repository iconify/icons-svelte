<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nlw6lrh6u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nlw6lrh6u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:notification-bell-on-solid" {...props}></Icon>
