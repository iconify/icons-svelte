<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nmv8uw20x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nmv8uw20x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:discourse-logo-filled" {...props}></Icon>
