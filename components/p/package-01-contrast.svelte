<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nyo7zp0ga.css';
import '../../css/v/v50bmacje.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nyo7zp0ga"/><path class="v50bmacje"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:package-01-contrast" {...props}></Icon>
