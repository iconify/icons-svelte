<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ac04-705x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ac04-705x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:dental-broken-filled" {...props}></Icon>
