<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eauapfbfe.css';
import '../../css/f/fg3rcjxvy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eauapfbfe"/><path class="fg3rcjxvy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:check-tick-square-broken-contrast" {...props}></Icon>
