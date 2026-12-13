<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pjwhr_bhh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pjwhr_bhh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:umbrella" {...props}></Icon>
