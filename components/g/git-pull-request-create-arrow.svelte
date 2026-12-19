<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wcds2jvar.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wcds2jvar"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:git-pull-request-create-arrow" {...props}></Icon>
