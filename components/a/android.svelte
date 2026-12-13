<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nkw32-94x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nkw32-94x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:android" {...props}></Icon>
