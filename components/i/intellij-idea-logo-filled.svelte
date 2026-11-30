<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mj-082bcr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mj-082bcr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:intellij-idea-logo-filled" {...props}></Icon>
