<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d2o5m9bjx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="d2o5m9bjx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:video-call-solid" {...props}></Icon>
