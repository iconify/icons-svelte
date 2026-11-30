<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a7l3uzutq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a7l3uzutq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:codefresh-logo" {...props}></Icon>
