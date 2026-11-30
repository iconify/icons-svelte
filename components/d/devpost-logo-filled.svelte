<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/prdo9rb7a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="prdo9rb7a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:devpost-logo-filled" {...props}></Icon>
