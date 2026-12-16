<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h3lh_yb6x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h3lh_yb6x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:video-user-solid" {...props}></Icon>
