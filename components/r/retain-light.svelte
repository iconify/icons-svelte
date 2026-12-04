<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wu5nfkfpe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":186,"height":174};
const content = `<path class="wu5nfkfpe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:retain-light" {...props}></Icon>
