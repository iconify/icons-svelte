<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dsfom7eny.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dsfom7eny"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shield-settings-corner" {...props}></Icon>
