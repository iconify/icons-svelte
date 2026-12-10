<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v6tlx1bgc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v6tlx1bgc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:ikea-bilresa-dual-button" {...props}></Icon>
