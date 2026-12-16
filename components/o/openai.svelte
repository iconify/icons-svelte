<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gv1mkybws.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gv1mkybws"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:openai" {...props}></Icon>
