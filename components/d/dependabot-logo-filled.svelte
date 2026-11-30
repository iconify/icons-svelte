<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pzb9nwj4c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pzb9nwj4c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dependabot-logo-filled" {...props}></Icon>
