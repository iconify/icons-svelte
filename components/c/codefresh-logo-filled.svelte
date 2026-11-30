<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dc5_d1bue.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dc5_d1bue"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:codefresh-logo-filled" {...props}></Icon>
