<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/di80aeoro.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="di80aeoro"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:search-minus" {...props}></Icon>
