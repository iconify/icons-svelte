<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gr70k1bwd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gr70k1bwd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:github-copilot" {...props}></Icon>
