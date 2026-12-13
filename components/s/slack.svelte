<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m3pb5ng0a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m3pb5ng0a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:slack" {...props}></Icon>
