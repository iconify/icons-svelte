<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y4fxutb6y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y4fxutb6y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:wakatime-logo-filled" {...props}></Icon>
