<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gyb84vb5g.css';
import '../../css/f/fu0mtacrt.css';
import '../../css/u/uvkimrb6s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="gyb84vb5g"/><path class="fu0mtacrt"/><path class="uvkimrb6s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:sonarqubeserver-wordmark" {...props}></Icon>
