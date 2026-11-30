<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uggk25bei.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uggk25bei"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:diamond" {...props}></Icon>
