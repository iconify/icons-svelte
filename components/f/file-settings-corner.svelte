<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v8pavg-_x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v8pavg-_x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-settings-corner" {...props}></Icon>
