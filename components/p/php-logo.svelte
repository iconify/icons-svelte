<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c-uu8-brr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c-uu8-brr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:php-logo" {...props}></Icon>
