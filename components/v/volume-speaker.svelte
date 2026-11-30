<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jh8q0-0kt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jh8q0-0kt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:volume-speaker" {...props}></Icon>
