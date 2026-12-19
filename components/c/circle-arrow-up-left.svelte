<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/afpups4tn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="afpups4tn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-up-left" {...props}></Icon>
