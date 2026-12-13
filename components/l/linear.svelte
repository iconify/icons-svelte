<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/drnebvmsd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="drnebvmsd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:linear" {...props}></Icon>
