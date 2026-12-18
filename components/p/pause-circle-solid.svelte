<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/efzds3usc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="efzds3usc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:pause-circle-solid" {...props}></Icon>
