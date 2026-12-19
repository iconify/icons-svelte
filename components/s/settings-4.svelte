<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dab35doma.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dab35doma"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:settings-4" {...props}></Icon>
