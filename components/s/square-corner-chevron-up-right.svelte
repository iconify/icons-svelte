<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i05fr3bcw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i05fr3bcw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-corner-chevron-up-right" {...props}></Icon>
