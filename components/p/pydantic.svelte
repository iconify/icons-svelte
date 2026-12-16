<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k3ip4yvre.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":139,"height":120};
const content = `<path class="k3ip4yvre"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:pydantic" {...props}></Icon>
