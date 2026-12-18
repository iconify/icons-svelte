<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ac91vrbah.css';
import '../../css/q/q0ydvd00a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ac91vrbah"/><path class="q0ydvd00a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-right-contrast" {...props}></Icon>
