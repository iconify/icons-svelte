<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mh5o-ybyo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mh5o-ybyo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:git-extensions-logo" {...props}></Icon>
