<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aowma5bxa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aowma5bxa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:git-compare-arrows" {...props}></Icon>
