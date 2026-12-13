<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v2o5j-bob.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v2o5j-bob"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:file-up" {...props}></Icon>
