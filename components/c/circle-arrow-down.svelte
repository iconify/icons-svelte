<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/begdh4b-a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="begdh4b-a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-down" {...props}></Icon>
