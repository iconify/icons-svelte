<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vzf4pubul.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="vzf4pubul"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:php-dark" {...props}></Icon>
